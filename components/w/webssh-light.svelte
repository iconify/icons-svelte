<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bg_m8lbpc.css';
import '../../css/l/lt-ugqu1z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="bg_m8lbpc"/><path class="lt-ugqu1z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:webssh-light" {...props}></Icon>

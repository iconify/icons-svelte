<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6fybublw.css';
import '../../css/s/svciewc0i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="c6fybublw"/><path class="svciewc0i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:vast-light" {...props}></Icon>

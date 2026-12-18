<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rv708ewtz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="rv708ewtz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:globus-light" {...props}></Icon>

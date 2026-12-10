<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q0o6zus_h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="q0o6zus_h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-clock-thin" {...props}></Icon>

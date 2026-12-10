<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_odad2gq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="o_odad2gq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:globe-pin-thin" {...props}></Icon>

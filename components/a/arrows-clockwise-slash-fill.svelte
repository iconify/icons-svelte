<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qpfao7bwx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="qpfao7bwx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:arrows-clockwise-slash-fill" {...props}></Icon>

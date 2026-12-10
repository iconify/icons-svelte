<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v-ro8z7ce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="v-ro8z7ce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-clock-thin" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/il_4jpblc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="il_4jpblc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:xylophone-thin" {...props}></Icon>

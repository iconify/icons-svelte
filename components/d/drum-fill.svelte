<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/ggbd8-uot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ggbd8-uot"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:drum-fill" {...props}></Icon>

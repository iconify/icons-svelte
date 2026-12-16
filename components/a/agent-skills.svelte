<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eh-36tb7v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="eh-36tb7v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:agent-skills" {...props}></Icon>

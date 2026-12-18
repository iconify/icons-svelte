<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8psa2qhx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="o8psa2qhx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="octicon:workflow-ai-16" {...props}></Icon>

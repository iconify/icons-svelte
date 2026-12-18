<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t53i2ubev.css';
import '../../css/m/m01pk7d-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t53i2ubev"/><path class="m01pk7d-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:sparkle-ai-01-duo-stroke" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mu3ai534r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mu3ai534r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-down-left" {...props}></Icon>

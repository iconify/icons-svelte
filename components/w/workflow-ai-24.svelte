<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aao_vt1rr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aao_vt1rr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="octicon:workflow-ai-24" {...props}></Icon>

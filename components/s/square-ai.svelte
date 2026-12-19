<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ax_0vbc4f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ax_0vbc4f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-ai" {...props}></Icon>

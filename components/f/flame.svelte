<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmzfv2reo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mmzfv2reo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="codex:flame" {...props}></Icon>

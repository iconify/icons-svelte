<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hud_r31ep.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hud_r31ep"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:chevron-left" {...props}></Icon>

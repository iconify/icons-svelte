<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/an7-r8bdy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="an7-r8bdy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:gemini-solid" {...props}></Icon>

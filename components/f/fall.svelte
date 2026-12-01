<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mub8pkbso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mub8pkbso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:fall" {...props}></Icon>

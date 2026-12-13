<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jwvjl17nz.css';
import '../../css/j/j7auhjbxg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jwvjl17nz secondary"/><path class="j7auhjbxg primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:webflow-duo" {...props}></Icon>

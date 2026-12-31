<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s6bt657ea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s6bt657ea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:superscript" {...props}></Icon>

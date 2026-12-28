<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dbn1perpz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dbn1perpz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:corner-left-up" {...props}></Icon>

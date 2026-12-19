<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u1siql4ty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u1siql4ty"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:large-language-model-video" {...props}></Icon>

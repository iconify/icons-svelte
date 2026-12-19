<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wv041936k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wv041936k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ai-skill" {...props}></Icon>

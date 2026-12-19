<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ic45aab4m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ic45aab4m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:large-language-model-image" {...props}></Icon>

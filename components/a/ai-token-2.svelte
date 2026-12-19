<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/he800zu4y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="he800zu4y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ai-token-2" {...props}></Icon>

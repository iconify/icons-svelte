<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q6bilebvg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q6bilebvg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bias-detection" {...props}></Icon>

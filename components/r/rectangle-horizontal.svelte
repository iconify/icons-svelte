<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmmqhqbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wmmqhqbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:rectangle-horizontal" {...props}></Icon>

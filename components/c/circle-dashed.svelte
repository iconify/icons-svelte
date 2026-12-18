<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2sj_hbft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a2sj_hbft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:circle-dashed" {...props}></Icon>

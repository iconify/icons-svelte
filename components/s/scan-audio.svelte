<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kqcq_obao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kqcq_obao"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:scan-audio" {...props}></Icon>

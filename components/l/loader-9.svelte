<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/umi51z3-q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="umi51z3-q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loader-9" {...props}></Icon>

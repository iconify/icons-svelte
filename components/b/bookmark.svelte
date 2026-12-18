<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tj9p_nzty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tj9p_nzty"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:bookmark" {...props}></Icon>

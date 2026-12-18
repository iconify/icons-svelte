<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oqw-4zj_b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oqw-4zj_b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cards" {...props}></Icon>

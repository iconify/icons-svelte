<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e78cyactg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e78cyactg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wrench" {...props}></Icon>

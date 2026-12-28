<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fclq1_bmg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fclq1_bmg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:armchair" {...props}></Icon>

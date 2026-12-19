<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qfmvy7x1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qfmvy7x1q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sparkles-4" {...props}></Icon>

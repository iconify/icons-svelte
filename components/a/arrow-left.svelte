<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p8q1vj79p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p8q1vj79p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:arrow-left" {...props}></Icon>

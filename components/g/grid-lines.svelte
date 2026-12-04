<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q5q_a-bdz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q5q_a-bdz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:grid-lines" {...props}></Icon>

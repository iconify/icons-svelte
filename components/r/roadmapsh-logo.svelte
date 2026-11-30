<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yqdud5m_f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yqdud5m_f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:roadmapsh-logo" {...props}></Icon>

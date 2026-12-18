<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bdxxk7pjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bdxxk7pjc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-big-left" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lo6o1u9ru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lo6o1u9ru"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:trapezoid" {...props}></Icon>

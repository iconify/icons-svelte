<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwf3jjbap.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lwf3jjbap"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:phone-lock" {...props}></Icon>

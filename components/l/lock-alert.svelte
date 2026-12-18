<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/az215ox3l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="az215ox3l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lock-alert" {...props}></Icon>

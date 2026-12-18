<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iojk94hbf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iojk94hbf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:component" {...props}></Icon>

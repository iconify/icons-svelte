<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jphw9-8dw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<rect class="jphw9-8dw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:checkbox" {...props}></Icon>

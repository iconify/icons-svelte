<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z3ie1gb8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z3ie1gb8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:paw-plus" {...props}></Icon>

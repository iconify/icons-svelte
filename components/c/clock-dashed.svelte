<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/acvdr3b-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="acvdr3b-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:clock-dashed" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kyw0btbyy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kyw0btbyy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:dinosaur" {...props}></Icon>

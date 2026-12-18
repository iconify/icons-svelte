<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o5h1pbcle.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o5h1pbcle"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fast-forward" {...props}></Icon>

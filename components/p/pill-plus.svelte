<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v9gkvzq9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v9gkvzq9g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pill-plus" {...props}></Icon>

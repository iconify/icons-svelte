<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eec1qb1pw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eec1qb1pw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:less-than" {...props}></Icon>

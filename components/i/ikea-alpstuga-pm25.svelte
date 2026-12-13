<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dabtsib2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dabtsib2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:ikea-alpstuga-pm25" {...props}></Icon>

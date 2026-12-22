<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pngt6hb5c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":300,"height":171};
const content = `<path class="pngt6hb5c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:ally-bank-dark" {...props}></Icon>

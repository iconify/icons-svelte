<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kdc8fppqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kdc8fppqb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:ikea-alpstuga-co2" {...props}></Icon>

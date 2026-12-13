<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fzdfaehss.css';
import '../../css/m/mum6gdnnl.css';
import '../../css/n/n0i4nuh2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":506,"height":506,"left":8,"top":-11};
const content = `<path class="fzdfaehss"/><path class="mum6gdnnl"/><path class="n0i4nuh2x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:altumptic" {...props}></Icon>

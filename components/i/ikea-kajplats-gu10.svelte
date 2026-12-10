<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n58cfcckn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n58cfcckn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:ikea-kajplats-gu10" {...props}></Icon>

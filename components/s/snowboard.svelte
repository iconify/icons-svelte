<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sv7ay2bxn.css';
import '../../css/c/cj9jq7bdj.css';
import '../../css/a/a9vfzddmv.css';
import '../../css/g/g0v-krcec.css';
import '../../css/v/vqp-9qbii.css';
import '../../css/e/e3awkg28t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="cj9jq7bdj wm-shadow"/><path class="a9vfzddmv wm-shadow"/><path class="g0v-krcec"/><path class="vqp-9qbii"/><path class="e3awkg28t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-brutal:snowboard" {...props}></Icon>

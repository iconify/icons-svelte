<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/omofmb5uf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="omofmb5uf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-3-bold" {...props}></Icon>

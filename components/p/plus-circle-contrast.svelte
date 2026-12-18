<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k2teu42yf.css';
import '../../css/z/zerf2wbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k2teu42yf"/><path class="zerf2wbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:plus-circle-contrast" {...props}></Icon>

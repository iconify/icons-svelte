<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ux56tib4c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ux56tib4c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:copper-gem" {...props}></Icon>

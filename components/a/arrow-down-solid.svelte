<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w_jv18clx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w_jv18clx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-down-solid" {...props}></Icon>

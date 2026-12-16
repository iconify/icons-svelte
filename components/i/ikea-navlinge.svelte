<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uezrgac5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uezrgac5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:ikea-navlinge" {...props}></Icon>

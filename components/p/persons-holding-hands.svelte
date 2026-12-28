<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4u3tekvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h4u3tekvp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:persons-holding-hands" {...props}></Icon>

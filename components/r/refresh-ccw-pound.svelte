<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ope_2mbqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ope_2mbqo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:refresh-ccw-pound" {...props}></Icon>

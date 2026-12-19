<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jii0fufac.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jii0fufac"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:select-minus" {...props}></Icon>

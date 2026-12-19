<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jw59in8yp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jw59in8yp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-flow-top" {...props}></Icon>

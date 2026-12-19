<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jbltddccz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jbltddccz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-triangle-right" {...props}></Icon>

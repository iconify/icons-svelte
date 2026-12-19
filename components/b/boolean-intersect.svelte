<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fxi81jbgr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fxi81jbgr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:boolean-intersect" {...props}></Icon>

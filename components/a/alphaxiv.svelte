<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jj94wqb8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jj94wqb8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:alphaxiv" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aebwf-bbz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aebwf-bbz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-square-diamond-plus" {...props}></Icon>

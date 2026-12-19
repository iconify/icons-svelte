<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/td8-5ebwe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="td8-5ebwe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-ellipses" {...props}></Icon>

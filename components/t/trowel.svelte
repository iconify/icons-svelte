<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/idr_0ac0i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="idr_0ac0i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:trowel" {...props}></Icon>

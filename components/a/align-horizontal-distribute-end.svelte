<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kdglsr0ze.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kdglsr0ze"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-horizontal-distribute-end" {...props}></Icon>

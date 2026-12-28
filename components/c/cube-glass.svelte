<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zyu6w9bmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zyu6w9bmv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:cube-glass" {...props}></Icon>

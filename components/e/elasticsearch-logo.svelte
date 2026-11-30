<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t12dm92uu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t12dm92uu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:elasticsearch-logo" {...props}></Icon>

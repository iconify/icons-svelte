<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lmc6a4bbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lmc6a4bbv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:datocms-logo" {...props}></Icon>

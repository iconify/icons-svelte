<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ej60ecb-l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ej60ecb-l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:magic-hat" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obnitwbec.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obnitwbec"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:grid-center-circle" {...props}></Icon>

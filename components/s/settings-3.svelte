<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o5xj_ubob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o5xj_ubob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:settings-3" {...props}></Icon>

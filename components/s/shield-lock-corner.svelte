<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/idniz2bmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="idniz2bmu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-lock-corner" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oapp5i-kp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oapp5i-kp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-check" {...props}></Icon>

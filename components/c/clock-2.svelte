<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oqs1f-beu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oqs1f-beu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clock-2" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hsvfs5b2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hsvfs5b2b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:barrel" {...props}></Icon>

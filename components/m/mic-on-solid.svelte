<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sii53yb0v.css';
import '../../css/g/gj983qbjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sii53yb0v"/><path class="gj983qbjb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:mic-on-solid" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bv7mc6bzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bv7mc6bzj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:personalization" {...props}></Icon>

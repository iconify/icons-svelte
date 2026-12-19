<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jf91lv0tu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jf91lv0tu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-star" {...props}></Icon>

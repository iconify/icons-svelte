<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vpfo6nb3l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vpfo6nb3l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-almost-equal" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fk1ms9bww.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fk1ms9bww"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text-wrap-2" {...props}></Icon>

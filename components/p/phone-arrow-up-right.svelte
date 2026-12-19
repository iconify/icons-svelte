<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pry4do_9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pry4do_9m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone-arrow-up-right" {...props}></Icon>

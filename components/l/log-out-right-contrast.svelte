<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o-7o13bwx.css';
import '../../css/j/jumc56bvv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o-7o13bwx"/><path class="jumc56bvv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:log-out-right-contrast" {...props}></Icon>

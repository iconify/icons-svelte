<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o-6llsb-o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o-6llsb-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-close-corner" {...props}></Icon>

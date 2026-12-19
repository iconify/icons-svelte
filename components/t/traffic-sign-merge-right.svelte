<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tt5ptmy3l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tt5ptmy3l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:traffic-sign-merge-right" {...props}></Icon>

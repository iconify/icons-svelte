<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bqc-5qi1x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bqc-5qi1x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:database-cloud" {...props}></Icon>

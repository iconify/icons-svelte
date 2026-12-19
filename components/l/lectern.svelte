<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/usy97s36a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="usy97s36a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lectern" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/ze4kcqb3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ze4kcqb3q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circles-switch" {...props}></Icon>

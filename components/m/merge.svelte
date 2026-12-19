<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kuglitbvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kuglitbvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:merge" {...props}></Icon>

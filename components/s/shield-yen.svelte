<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bo8hgac9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bo8hgac9d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-yen" {...props}></Icon>

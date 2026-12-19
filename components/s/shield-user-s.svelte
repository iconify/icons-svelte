<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qix-nybbn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qix-nybbn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shield-user-s" {...props}></Icon>

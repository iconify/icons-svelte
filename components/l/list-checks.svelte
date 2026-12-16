<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lua48flmn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lua48flmn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:list-checks" {...props}></Icon>

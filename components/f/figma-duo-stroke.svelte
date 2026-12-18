<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lo2efjnbt.css';
import '../../css/x/xesq0wd5f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lo2efjnbt"/><path class="xesq0wd5f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:figma-duo-stroke" {...props}></Icon>

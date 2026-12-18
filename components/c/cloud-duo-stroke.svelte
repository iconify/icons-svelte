<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f09hpteui.css';
import '../../css/x/xsaqg7g3b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f09hpteui"/><path class="xsaqg7g3b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-duo-stroke" {...props}></Icon>

<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v8wjctl0l.css';
import '../../css/h/hld_5ccvz.css';
import '../../css/f/f00cqtphf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v8wjctl0l"/><path class="hld_5ccvz"/><path class="f00cqtphf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-alt-duo-solid" {...props}></Icon>

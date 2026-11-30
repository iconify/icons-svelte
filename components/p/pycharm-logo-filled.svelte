<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jp3240bkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jp3240bkk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pycharm-logo-filled" {...props}></Icon>

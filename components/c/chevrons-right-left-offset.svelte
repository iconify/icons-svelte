<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uzjhwojkr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uzjhwojkr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chevrons-right-left-offset" {...props}></Icon>

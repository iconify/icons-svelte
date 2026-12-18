<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b368kcbks.css';
import '../../css/v/v-4ig6aev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b368kcbks"/><path class="v-4ig6aev"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:package-01-duo-stroke" {...props}></Icon>
